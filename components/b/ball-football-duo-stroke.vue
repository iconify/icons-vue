<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ueu_ygbzh.css';
import '../../css/w/wfgtpebiq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ueu_ygbzh"/><path class="wfgtpebiq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:ball-football-duo-stroke" /></template>
