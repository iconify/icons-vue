<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h5en62bgz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h5en62bgz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:temperature-filled" /></template>
