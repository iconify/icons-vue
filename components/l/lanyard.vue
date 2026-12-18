<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/na3_0kbyi.css';
import '../../css/v/viubcwhal.css';
import '../../css/u/urcq6ybwe.css';
import '../../css/p/pzv7wcsrz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="na3_0kbyi"/><rect class="viubcwhal"/><circle class="urcq6ybwe"/><path class="pzv7wcsrz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:lanyard" /></template>
