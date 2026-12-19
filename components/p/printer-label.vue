<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/u4iza-btn.css';
import '../../css/k/ka8o7eohp.css';
import '../../css/e/efyougp5y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="u4iza-btn"/><rect class="ka8o7eohp"/><path class="efyougp5y"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="siunta:printer-label" /></template>
