# leave-management-system
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

class CreateDeviceMappingsAndRawEvents extends Migration
{
    public function up()
    {
        Schema::create('device_users', function (Blueprint $table) {
            $table->bigIncrements('id');
            $table->bigInteger('tenant_id')->unsigned();
            $table->bigInteger('device_id')->unsigned();
            $table->string('device_user_id', 128); // id المستخدم في قاعدة الجهاز/BioStar
            $table->bigInteger('employee_id')->unsigned()->nullable(); // ربط للموظف
            $table->string('badge_id', 128)->nullable(); // لو البطاقات مستخدمة
            $table->json('metadata')->nullable();
            $table->timestamps();

            $table->unique(['tenant_id','device_id','device_user_id']);
        });

        Schema::create('device_raw_events', function (Blueprint $table) {
            $table->bigIncrements('id');
            $table->bigInteger('tenant_id')->unsigned();
            $table->bigInteger('device_id')->unsigned()->nullable();
            $table->string('device_user_id', 128)->nullable();
            $table->string('event_id', 128)->nullable();
            $table->timestampTz('event_timestamp')->nullable();
            $table->string('event_type', 64)->nullable();
            $table->json('payload')->nullable(); // الحزمة الخام كاملة
            $table->boolean('processed')->default(false);
            $table->timestampTz('processed_at')->nullable();
            $table->text('error_message')->nullable();
            $table->timestamps();

            $table->index(['tenant_id','device_id']);
            $table->index(['tenant_id','device_user_id']);
        });
    }

    public function down()
    {
        Schema::dropIfExists('device_raw_events');
        Schema::dropIfExists('device_users');
    }
}
