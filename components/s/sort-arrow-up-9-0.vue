<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tw1a9wf0z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tw1a9wf0z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:sort-arrow-up-9-0" /></template>
