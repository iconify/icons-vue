<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bkfaepben.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bkfaepben"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:openvpn-logo-filled" /></template>
