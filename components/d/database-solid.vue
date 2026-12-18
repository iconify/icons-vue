<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zr3m0j8kt.css';
import '../../css/i/iu_mp3bgq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="zr3m0j8kt"/><path clip-rule="evenodd" class="iu_mp3bgq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:database-solid" /></template>
