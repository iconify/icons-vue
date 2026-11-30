<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/ccwce9aez.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ccwce9aez"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:openstack-logo" /></template>
