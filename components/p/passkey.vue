<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/ltn0mxcqy.css';
import '../../css/x/x6j_4zsqb.css';
import '../../css/w/wutjzvb8z.css';
import '../../css/l/loyu8obtu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="ltn0mxcqy"/><path class="x6j_4zsqb"/><circle class="wutjzvb8z"/><path class="loyu8obtu"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:passkey" /></template>
