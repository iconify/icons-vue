<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/itaqozoll.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="itaqozoll"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:matomo-logo-filled" /></template>
