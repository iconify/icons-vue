<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rj3gopbeb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rj3gopbeb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:align-box-center-bottom-filled" /></template>
