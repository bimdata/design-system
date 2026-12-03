<template>
  <main class="article article-textarea">
    <div class="article-wrapper">
      <BIMDataText
        component="h1"
        :color="currentTheme === 'theme-dark' ? 'color-white' : 'color-primary'"
      >
        {{ $route.name }}
      </BIMDataText>
      <ComponentCode
        :componentTitle="$route.name"
        language="javascript"
        codepenLink="https://codepen.io/bimdata/pen/zYqYZrr"
        githubLink="https://github.com/bimdata/design-system/blob/develop/src/BIMDataComponents/BIMDataTextarea/BIMDataTextarea.vue"
      >
        <template #module>
          <BIMDataTextarea
            label="textarea label"
            name="example"
            v-model="textarea"
            :autofocus="autofocus"
            :placeholder="getPlaceholder()"
            :borderRadius="borderRadiusInput"
            :disabled="disabled"
            :readonly="readonly"
            :fitContent="fitContent"
            :resizable="resizable"
            :success="success"
            :successMessage="successMessage"
            :error="error"
            :errorMessage="errorMessage"
            :backgroundColor="backgroundColorInput"
            :borderColor="borderColorInput"
          />
        </template>

        <template #parameters>
          <BIMDataCheckbox text="autofocus" v-model="autofocus" />
          <BIMDataCheckbox text="placeholder" v-model="placeholder" />
          <BIMDataCheckbox text="disabled" v-model="disabled" />
          <BIMDataCheckbox text="readonly" v-model="readonly" />
          <BIMDataCheckbox text="fitContent" v-model="fitContent" />
          <BIMDataCheckbox text="resizable" v-model="resizable" />
          <BIMDataInput
            v-model="borderRadiusInput"
            label="Change border-radius"
            backgroundColor="white"
          />
          <BIMDataInput
            v-model="backgroundColorInput"
            label="Change background-color"
            backgroundColor="white"
          />
          <BIMDataInput
            v-model="borderColorInput"
            label="Change border-color"
            backgroundColor="white"
          />
          <BIMDataCheckbox text="success" v-model="success" />
          <BIMDataInput v-model="successMessage" placeholder="successMessage" />
          <BIMDataCheckbox text="error" v-model="error" />
          <BIMDataInput v-model="errorMessage" placeholder="errorMessage" />
        </template>

        <template #import>
          import BIMDataTextarea from
          "@bimdata/design-system/src/BIMDataComponents/BIMDataTextarea/BIMDataTextarea.vue";
        </template>

        <template #code>
          <pre>
            &lt;BIMDataTextarea
              label="textarea label"
              name="example"
              v-model="textarea"
              {{ autofocus ? ':autofocus="true"' : "" }}
              {{ placeholder ? ':placeholder="true"' : "" }}
              {{ disabled ? ':disabled="true"' : "" }}
              {{ readonly ? ':readonly="true"' : "" }}
              {{ fitContent ? "fitContent" : "" }}
              {{ resizable ? "resizable" : "" }}
              {{ success ? "success" : "" }}
              {{ successMessage ? "successMessage" : "" }}
              {{ error ? "error" : "" }}
              {{ errorMessage ? "errorMessage" : "" }}
              {{ getInputAttributes() }}
            /&gt;
          </pre>
        </template>
      </ComponentCode>

      <div class="m-t-12">
        <BIMDataText component="h5" color="color-primary" margin="15px 0 0"
          >Props:</BIMDataText
        >
        <BIMDataTable :columns="propsData[0]" :rows="propsData.slice(1)" />
        <div class="m-t-24">
          <BIMDataText component="h5" color="color-primary" margin="15px 0 10px"
            >Events:</BIMDataText
          >
          <BIMDataTable :columns="eventsData[0]" :rows="eventsData.slice(1)" />
        </div>
        <BIMDataText component="h5" color="color-primary" margin="15px 0 0"
          >nota bene:
        </BIMDataText>
        <BIMDataText component="span" color="color-primary" margin="15px 5px">
          This component use the $attrs attribute provided by Vue. Therefore all
          native attribute of this tag are workable.
          <a
            href="https://vuejs.org/v2/guide/components-props.html#Disabling-Attribute-Inheritance"
            target="_blank"
            >More info about $attrs</a
          ></BIMDataText
        >
      </div>
    </div>
  </main>
</template>

<script>
import ComponentCode from "../../Elements/ComponentCode/ComponentCode.vue";

export default {
  components: {
    ComponentCode,
  },
  data() {
    return {
      textarea: null,
      autofocus: false,
      placeholder: false,
      disabled: false,
      readonly: false,
      fitContent: false,
      resizable: true,
      success: false,
      successMessage: "",
      error: false,
      errorMessage: "",
      borderRadiusInput: "8px",
      backgroundColorInput: "var(--color-silver-light)",
      borderColorInput: "",
      propsData: [
        ["Props", "Type", "Default value", "Description"],
        [
          "name",
          "[String, Number]",
          "null",
          "Use this props to give a name to your textarea. Be careful, this props also serves for the id of the textarea, as well as for the 'for' of the label.",
        ],
        [
          "placeholder",
          "String",
          "null",
          "Use this props to add a placeholder to your textarea.",
        ],
        [
          "label",
          "String",
          "' '",
          "Use this props to add a label to your textarea.",
        ],
        [
          "width",
          "[Number, String]",
          "150px",
          "Use this props to change the width of the textarea component.",
        ],
        [
          "height",
          "[Number, String]",
          "32px",
          "Use this props to change the height of the textarea component.",
        ],
        [
          "fitContent",
          "Boolean",
          "false",
          "Use this boolean to make textarea fit the content",
        ],
        [
          "resizable",
          "Boolean",
          "true",
          "Use this boolean to make textarea resizable",
        ],
        [
          "borderRadius",
          "String",
          "8px",
          "Use this props to change the border-radius of the textarea.",
        ],
        [
          "backgroundColor",
          "String",
          "var(--color-silver-light)",
          "Use this props to change the background-color of the textarea. Ignored in dark mode.",
        ],
        [
          "borderColor",
          "String",
          "null",
          "Use this props to add a 1px solid border of this color. No border if not set.",
        ],
        [
          "success",
          "Boolean",
          "false",
          "Use this boolean to make textarea color green (success)",
        ],
        [
          "successMessage",
          "String",
          "",
          "Use this props to add a green text (success)",
        ],
        [
          "error",
          "Boolean",
          "false",
          "Use this boolean to make textarea color red (error)",
        ],
        [
          "errorMessage",
          "String",
          "",
          "Use this props to add a red text (error)",
        ],
      ],
      eventsData: [
        ["Event name", "Payload"],
        ["update:modelValue", "The input value."],
      ],
    };
  },
  inject: ["BIMDATA_DESIGN_SYSTEM_DARK_THEME"],
  computed: {
    currentTheme() {
      return this.BIMDATA_DESIGN_SYSTEM_DARK_THEME
        ? "theme-dark"
        : "theme-light";
    },
  },
  methods: {
    getPlaceholder() {
      if (this.placeholder) {
        this.placeholder = true;
        return "placeholder here";
      }
    },
    getInputAttributes() {
      const attrs = [];
      if (this.borderRadiusInput)
        attrs.push(`borderRadius="${this.borderRadiusInput}"`);
      if (this.backgroundColorInput)
        attrs.push(`backgroundColor="${this.backgroundColorInput}"`);
      if (this.borderColorInput)
        attrs.push(`borderColor="${this.borderColorInput}"`);
    },
  },
};
</script>
