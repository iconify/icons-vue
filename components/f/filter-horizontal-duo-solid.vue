<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bzmi6_8sa.css';
import '../../css/s/szphw4sxc.css';
import '../../css/w/w0o7f6b0z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bzmi6_8sa"/><path class="szphw4sxc"/><path class="w0o7f6b0z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:filter-horizontal-duo-solid" /></template>
