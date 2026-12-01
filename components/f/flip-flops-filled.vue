<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/twn0s2b5s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="twn0s2b5s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:flip-flops-filled" /></template>
