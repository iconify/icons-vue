<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y6s-9u54u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y6s-9u54u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-double-arch" /></template>
