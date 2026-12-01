<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f4n31bb9l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f4n31bb9l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:empathize-filled" /></template>
