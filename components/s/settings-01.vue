<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/te1c5_bju.css';
import '../../css/d/diqasac-o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="te1c5_bju"/><path class="diqasac-o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:settings-01" /></template>
