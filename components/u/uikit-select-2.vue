<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x6nwig90r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x6nwig90r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:uikit-select-2" /></template>
