<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fuvqgq57m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fuvqgq57m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:notification-bell-on" /></template>
