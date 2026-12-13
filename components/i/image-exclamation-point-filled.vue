<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yb00bubtv.css';
import '../../css/v/vpgnnyb5l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="yb00bubtv"/><path class="vpgnnyb5l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:image-exclamation-point-filled" /></template>
