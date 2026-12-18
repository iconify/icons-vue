<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/w/we_qcx-bt.css';
import '../../css/f/fcz3-wtnx.css';
import '../../css/q/q-9nypbtt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="we_qcx-bt"/><path class="fcz3-wtnx"/><path class="q-9nypbtt"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:git-commit" /></template>
