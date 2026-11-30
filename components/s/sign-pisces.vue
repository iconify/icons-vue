<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e72vb0bhm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e72vb0bhm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="esoteric:sign-pisces" /></template>
