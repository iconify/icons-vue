<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mu4ybhb5p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mu4ybhb5p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:shield-ellipsis-solid" /></template>
