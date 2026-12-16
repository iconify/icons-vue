<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/njx2srb_r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="njx2srb_r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:outdent" /></template>
