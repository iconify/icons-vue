<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mb2p-lbdf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mb2p-lbdf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:flask" /></template>
