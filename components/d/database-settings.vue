<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nb7pf7bxf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nb7pf7bxf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:database-settings" /></template>
