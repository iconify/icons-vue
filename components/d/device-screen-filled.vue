<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y7x5t3bfv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y7x5t3bfv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:device-screen-filled" /></template>
