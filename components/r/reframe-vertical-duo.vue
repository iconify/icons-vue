<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g8l923lnx.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/w/w_jxjdbeb.css';
import '../../css/t/t5tbo7ber.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g8l923lnx secondary"/><g class="dt0cm9dhy primary"><path class="w_jxjdbeb"/><path class="t5tbo7ber"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:reframe-vertical-duo" /></template>
