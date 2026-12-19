<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/h7fq3z3sj.css';
import '../../css/j/jrxwwdrxe.css';
import '../../css/p/po7410n6h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="h7fq3z3sj"/><path class="jrxwwdrxe"/><path class="po7410n6h"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:shield-security-broken" /></template>
