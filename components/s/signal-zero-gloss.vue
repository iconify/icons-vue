<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/erafydg9m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="erafydg9m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:signal-zero-gloss" /></template>
