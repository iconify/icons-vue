<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t3cgc3piv.css';
import '../../css/y/yareoqbos.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t3cgc3piv"/><path class="yareoqbos"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:sidebar-menu-contrast" /></template>
