<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yvep50bzk.css';
import '../../css/q/qn1ltab8e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yvep50bzk"/><path class="qn1ltab8e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:alarm-contrast" /></template>
