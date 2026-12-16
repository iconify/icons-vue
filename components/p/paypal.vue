<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/byt6prb3s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="byt6prb3s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:paypal" /></template>
