<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tjv-apb8c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tjv-apb8c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:device-sd-card-filled" /></template>
