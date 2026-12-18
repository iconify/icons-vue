<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m5a8uxbxd.css';
import '../../css/y/yi6v78vup.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="m5a8uxbxd"/><path class="yi6v78vup"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:water-droplet-duo-solid" /></template>
