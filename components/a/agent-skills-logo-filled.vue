<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ubsh4qbgk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ubsh4qbgk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:agent-skills-logo-filled" /></template>
