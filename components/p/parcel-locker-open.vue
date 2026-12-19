<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/haah4xbtr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="haah4xbtr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="siunta:parcel-locker-open" /></template>
