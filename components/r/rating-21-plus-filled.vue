<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ilm_5ibuz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ilm_5ibuz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:rating-21-plus-filled" /></template>
