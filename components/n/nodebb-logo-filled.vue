<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dc-6s81yp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dc-6s81yp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:nodebb-logo-filled" /></template>
