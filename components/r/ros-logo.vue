<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/ze_8vhbax.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ze_8vhbax"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:ros-logo" /></template>
