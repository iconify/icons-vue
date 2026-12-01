<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wimufwpmi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wimufwpmi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:freeze-column-filled" /></template>
