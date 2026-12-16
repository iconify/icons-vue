<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jek4hmbhs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jek4hmbhs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:npm" /></template>
