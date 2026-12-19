<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ef0030bqw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ef0030bqw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:api-2" /></template>
