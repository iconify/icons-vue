<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wor9703ed.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wor9703ed"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:openstack-logo-filled" /></template>
