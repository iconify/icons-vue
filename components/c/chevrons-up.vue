<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p4y4r_z0i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p4y4r_z0i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:chevrons-up" /></template>
