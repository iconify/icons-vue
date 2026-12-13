<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nkw32-94x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nkw32-94x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:android" /></template>
