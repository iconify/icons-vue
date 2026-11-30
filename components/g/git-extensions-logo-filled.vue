<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bp2iptbix.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bp2iptbix"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:git-extensions-logo-filled" /></template>
