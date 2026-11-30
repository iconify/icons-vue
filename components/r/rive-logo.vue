<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x6fu-xabk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x6fu-xabk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:rive-logo" /></template>
