<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pfw6ibcnp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pfw6ibcnp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:server-user" /></template>
