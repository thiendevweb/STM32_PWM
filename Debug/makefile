################################################################################
# Automatically-generated file. Do not edit!
# Toolchain: GNU Tools for STM32 (14.3.rel1)
################################################################################

-include ../makefile.init

RM := rm -rf

# All of the sources participating in the build are defined here
-include sources.mk
-include Drivers/STM32F1xx_HAL_Driver/Src/subdir.mk
-include Core/Startup/subdir.mk
-include Core/Src/subdir.mk
-include objects.mk

ifneq ($(MAKECMDGOALS),clean)
ifneq ($(strip $(S_DEPS)),)
-include $(S_DEPS)
endif
ifneq ($(strip $(S_UPPER_DEPS)),)
-include $(S_UPPER_DEPS)
endif
ifneq ($(strip $(C_DEPS)),)
-include $(C_DEPS)
endif
endif

-include ../makefile.defs

OPTIONAL_TOOL_DEPS := \
$(wildcard ../makefile.defs) \
$(wildcard ../makefile.init) \
$(wildcard ../makefile.targets) \


BUILD_ARTIFACT_NAME := Three_Phase_PWM_Center
BUILD_ARTIFACT_EXTENSION := elf
BUILD_ARTIFACT_PREFIX :=
BUILD_ARTIFACT := $(BUILD_ARTIFACT_PREFIX)$(BUILD_ARTIFACT_NAME)$(if $(BUILD_ARTIFACT_EXTENSION),.$(BUILD_ARTIFACT_EXTENSION),)

# Add inputs and outputs from these tool invocations to the build variables 
EXECUTABLES += \
Three_Phase_PWM_Center.elf \

MAP_FILES += \
Three_Phase_PWM_Center.map \

SIZE_OUTPUT += \
default.size.stdout \

OBJDUMP_LIST += \
Three_Phase_PWM_Center.list \

OBJCOPY_HEX += \
Three_Phase_PWM_Center.hex \

OBJCOPY_BIN += \
Three_Phase_PWM_Center.bin \


# All Target
all: main-build

# Main-build Target
main-build: Three_Phase_PWM_Center.elf secondary-outputs

# Tool invocations
Three_Phase_PWM_Center.elf Three_Phase_PWM_Center.map: $(OBJS) $(USER_OBJS) E:\company_workspace\STM32_Projects\Workspace\Three_Phase_PWM_Center\STM32F103C8TX_FLASH.ld makefile objects.list $(OPTIONAL_TOOL_DEPS)
	arm-none-eabi-gcc -o "Three_Phase_PWM_Center.elf" @"objects.list" $(USER_OBJS) $(LIBS) -mcpu=cortex-m3 -T"E:\company_workspace\STM32_Projects\Workspace\Three_Phase_PWM_Center\STM32F103C8TX_FLASH.ld" --specs=nosys.specs -Wl,-Map="Three_Phase_PWM_Center.map" -Wl,--gc-sections -static --specs=nano.specs -mfloat-abi=soft -mthumb -u _printf_float -u _scanf_float -Wl,--start-group -lc -lm -Wl,--end-group
	@echo 'Finished building target: $@'
	@echo ' '

default.size.stdout: $(EXECUTABLES) makefile objects.list $(OPTIONAL_TOOL_DEPS)
	arm-none-eabi-size  $(EXECUTABLES)
	@echo 'Finished building: $@'
	@echo ' '

Three_Phase_PWM_Center.list: $(EXECUTABLES) makefile objects.list $(OPTIONAL_TOOL_DEPS)
	arm-none-eabi-objdump -h -S $(EXECUTABLES) > "Three_Phase_PWM_Center.list"
	@echo 'Finished building: $@'
	@echo ' '

Three_Phase_PWM_Center.hex: $(EXECUTABLES) makefile objects.list $(OPTIONAL_TOOL_DEPS)
	arm-none-eabi-objcopy  -O ihex $(EXECUTABLES) "Three_Phase_PWM_Center.hex"
	@echo 'Finished building: $@'
	@echo ' '

Three_Phase_PWM_Center.bin: $(EXECUTABLES) makefile objects.list $(OPTIONAL_TOOL_DEPS)
	arm-none-eabi-objcopy  -O binary $(EXECUTABLES) "Three_Phase_PWM_Center.bin"
	@echo 'Finished building: $@'
	@echo ' '

# Other Targets
clean:
	-$(RM) Three_Phase_PWM_Center.bin Three_Phase_PWM_Center.elf Three_Phase_PWM_Center.hex Three_Phase_PWM_Center.list Three_Phase_PWM_Center.map default.size.stdout
	-@echo ' '

secondary-outputs: $(SIZE_OUTPUT) $(OBJDUMP_LIST) $(OBJCOPY_HEX) $(OBJCOPY_BIN)

fail-specified-linker-script-missing:
	@echo 'Error: Cannot find the specified linker script. Check the linker settings in the build configuration.'
	@exit 2

warn-no-linker-script-specified:
	@echo 'Warning: No linker script specified. Check the linker settings in the build configuration.'

.PHONY: all clean dependents main-build fail-specified-linker-script-missing warn-no-linker-script-specified

-include ../makefile.targets
