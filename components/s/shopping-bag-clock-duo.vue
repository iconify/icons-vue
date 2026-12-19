<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lw9bs1cih.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/j/jckb10bak.css';
import '../../css/i/i9wjx3bnp.css';
import '../../css/v/v54j6cczn.css';
import '../../css/c/c_8plesun.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lw9bs1cih secondary"/><g class="dt0cm9dhy primary"><path class="jckb10bak"/><path class="i9wjx3bnp"/><path class="v54j6cczn"/><path class="c_8plesun"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:shopping-bag-clock-duo" /></template>
