<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hrptffm7j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hrptffm7j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:table-insert-row-before" /></template>
