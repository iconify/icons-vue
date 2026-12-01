<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/iw4el70hf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="iw4el70hf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:traffic-lights-filled" /></template>
