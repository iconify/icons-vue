<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zeexte7ds.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zeexte7ds"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:piano-filled" /></template>
