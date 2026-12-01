<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o2uij65ag.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o2uij65ag"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:file-plus-filled" /></template>
