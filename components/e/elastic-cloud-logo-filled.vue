<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qmj2ss35o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qmj2ss35o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:elastic-cloud-logo-filled" /></template>
