<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zy2crhb_u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zy2crhb_u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:airplay" /></template>
