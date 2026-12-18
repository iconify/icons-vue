<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gv986k5rf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gv986k5rf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:infinity" /></template>
