<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y9tr6bcfx.css';
import '../../css/q/qlx_w6buh.css';
import '../../css/a/a3wqafbuh.css';
import '../../css/o/opr6xcckh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="y9tr6bcfx"><path class="qlx_w6buh"/><path class="a3wqafbuh"/><path class="opr6xcckh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:door" /></template>
