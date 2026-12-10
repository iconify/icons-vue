<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ewulbjb1d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="ewulbjb1d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:alarm-snooze" /></template>
