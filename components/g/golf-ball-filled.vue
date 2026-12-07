<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uko3ar4td.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="uko3ar4td"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:golf-ball-filled" /></template>
