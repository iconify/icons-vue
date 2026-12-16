<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a05hpsbmg.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/u/uin5ipbxu.css';
import '../../css/e/ea6uf6bbn.css';
import '../../css/a/aeuwsnb8d.css';
import '../../css/f/fivnmcbwi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="a05hpsbmg secondary"/><g class="dt0cm9dhy primary"><path class="uin5ipbxu"/><path class="ea6uf6bbn"/><path class="aeuwsnb8d"/><path class="fivnmcbwi"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:camera-plus-duo" /></template>
