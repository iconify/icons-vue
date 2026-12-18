<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y9tr6bcfx.css';
import '../../css/c/cjt4judfd.css';
import '../../css/d/dr5t4kbpi.css';
import '../../css/e/es8-dcbnt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="y9tr6bcfx"><path class="cjt4judfd"/><path class="dr5t4kbpi"/><path class="es8-dcbnt"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:printer" /></template>
