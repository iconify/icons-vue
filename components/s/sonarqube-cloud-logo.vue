<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mq93-xbhs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mq93-xbhs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:sonarqube-cloud-logo" /></template>
