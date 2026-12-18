<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/ac91vrbah.css';
import '../../css/q/q0ydvd00a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ac91vrbah"/><path class="q0ydvd00a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:arrow-right-contrast" /></template>
