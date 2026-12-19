<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ule3n6_7w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ule3n6_7w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:emoji-snooze" /></template>
