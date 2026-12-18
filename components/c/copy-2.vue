<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kiu1bcvll.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kiu1bcvll"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:copy-2" /></template>
