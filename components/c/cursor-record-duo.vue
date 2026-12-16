<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yga8a_b-w.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/d/da-ioybja.css';
import '../../css/i/iu1v0tp5j.css';
import '../../css/w/w4u7vsb6u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="secondary yga8a_b-w"/><g class="dt0cm9dhy primary"><path class="da-ioybja"/><path class="iu1v0tp5j"/><path class="w4u7vsb6u"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:cursor-record-duo" /></template>
