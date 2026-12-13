<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/ri5x1mbmc.css';
import '../../css/o/owms0752w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ri5x1mbmc secondary"/><path class="owms0752w primary"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:slack-duo" /></template>
