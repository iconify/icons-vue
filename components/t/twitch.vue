<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hw0gam37n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hw0gam37n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:twitch" /></template>
