<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pia3lbbhr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pia3lbbhr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:address-pool" /></template>
