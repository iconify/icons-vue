<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s4ndk7t_l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s4ndk7t_l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:envoy-proxy-logo" /></template>
