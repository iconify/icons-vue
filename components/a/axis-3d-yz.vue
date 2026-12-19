<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/giluix46m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="giluix46m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:axis-3d-yz" /></template>
