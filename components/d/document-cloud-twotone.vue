<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/u1mogcx4h.css';
import '../../css/e/ettzxw6bj.css';
import '../../css/n/noyz8j3kg.css';
import '../../css/f/ffchvxtau.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="u1mogcx4h"/><path class="ettzxw6bj"/><path class="noyz8j3kg"/><path class="ffchvxtau"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:document-cloud-twotone" /></template>
