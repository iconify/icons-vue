<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s3j6uciac.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s3j6uciac"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:ikea-alpstuga-air-quality" /></template>
