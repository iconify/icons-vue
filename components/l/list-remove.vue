<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/vlnzhpbwh.css';
import '../../css/m/m_nk2rb0o.css';
import '../../css/c/cr2jnd9mf.css';
import '../../css/y/yr0l6zbof.css';
import '../../css/g/gean5trfc.css';
import '../../css/f/f6v8mccec.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vlnzhpbwh"/><path class="m_nk2rb0o"/><path class="cr2jnd9mf"/><path class="yr0l6zbof"/><path class="gean5trfc"/><path class="f6v8mccec"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:list-remove" /></template>
