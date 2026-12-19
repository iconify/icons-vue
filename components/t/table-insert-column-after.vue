<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vza1-ac4h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vza1-ac4h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:table-insert-column-after" /></template>
