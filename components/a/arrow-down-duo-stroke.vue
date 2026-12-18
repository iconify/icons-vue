<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rek90zbbt.css';
import '../../css/h/htb733bih.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rek90zbbt"/><path class="htb733bih"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:arrow-down-duo-stroke" /></template>
