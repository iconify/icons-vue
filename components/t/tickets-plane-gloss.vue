<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f5rz94bfu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f5rz94bfu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:tickets-plane-gloss" /></template>
