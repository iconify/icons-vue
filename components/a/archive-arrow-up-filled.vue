<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cfwpqsuid.css';
import '../../css/q/qoun3rzlt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="cfwpqsuid"/><path class="qoun3rzlt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:archive-arrow-up-filled" /></template>
