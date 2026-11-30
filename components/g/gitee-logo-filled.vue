<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gytxbubrw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gytxbubrw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:gitee-logo-filled" /></template>
