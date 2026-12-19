<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/akgslx5ah.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="akgslx5ah"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:devops" /></template>
