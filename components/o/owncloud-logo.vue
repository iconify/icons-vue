<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gq9klyr8n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gq9klyr8n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:owncloud-logo" /></template>
