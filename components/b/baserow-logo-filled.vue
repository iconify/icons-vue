<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s-we0jboo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s-we0jboo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:baserow-logo-filled" /></template>
