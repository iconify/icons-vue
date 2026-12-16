<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zpbkjvvdm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zpbkjvvdm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:cassette-tape-solid" /></template>
