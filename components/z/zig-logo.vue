<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h7p-hbb6i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h7p-hbb6i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:zig-logo" /></template>
