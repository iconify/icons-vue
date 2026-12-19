<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/ldk811m7t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ldk811m7t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:block-storage" /></template>
