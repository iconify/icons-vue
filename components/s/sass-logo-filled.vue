<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/iemr8d0jx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="iemr8d0jx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:sass-logo-filled" /></template>
