<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/emrr_8bmj.css';
import '../../css/q/q1cx0fbip.css';
import '../../css/t/thma_tblk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="emrr_8bmj"/><path class="q1cx0fbip"/><path class="thma_tblk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:ai-01" /></template>
