<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s3b_v9ajr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s3b_v9ajr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:border-all-open-left" /></template>
