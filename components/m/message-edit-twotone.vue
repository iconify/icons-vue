<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/vx2-p1bjy.css';
import '../../css/f/fj-6xh4wb.css';
import '../../css/y/y3vwr7v-k.css';
import '../../css/y/y8yvklbid.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vx2-p1bjy"/><g class="fj-6xh4wb"><path class="y3vwr7v-k"/><path class="y8yvklbid"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:message-edit-twotone" /></template>
