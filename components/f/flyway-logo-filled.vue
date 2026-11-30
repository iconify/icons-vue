<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qm6x1uaor.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qm6x1uaor"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:flyway-logo-filled" /></template>
