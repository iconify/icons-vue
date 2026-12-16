<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i3zmdubni.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="i3zmdubni"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:coughing-face-with-phlegm-in-circle-outline" /></template>
