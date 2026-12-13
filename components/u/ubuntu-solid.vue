<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/agxv6ubut.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="agxv6ubut"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:ubuntu-solid" /></template>
