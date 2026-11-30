<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y9002xbdr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y9002xbdr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:checkmarx-logo-filled" /></template>
