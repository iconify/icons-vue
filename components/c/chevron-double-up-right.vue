<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gn0_3xpww.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gn0_3xpww"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chevron-double-up-right" /></template>
