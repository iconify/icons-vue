<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a2hvw8bww.css';
import '../../css/j/jf1b3u1-e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="a2hvw8bww"/><path class="jf1b3u1-e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:calendar-solid" /></template>
