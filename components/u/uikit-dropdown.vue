<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/om_f6hm1p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="om_f6hm1p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:uikit-dropdown" /></template>
