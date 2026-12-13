<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/camxhyryh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="camxhyryh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:message-sparkle" /></template>
