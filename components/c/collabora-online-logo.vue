<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pe5k7pbxf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pe5k7pbxf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:collabora-online-logo" /></template>
