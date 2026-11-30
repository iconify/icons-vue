<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o1f7_odif.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o1f7_odif"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:kibana-logo-filled" /></template>
