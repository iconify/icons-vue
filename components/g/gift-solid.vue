<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/aib362b3g.css';
import '../../css/t/twijcfbbu.css';
import '../../css/q/q7w01z_om.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="aib362b3g"/><path class="twijcfbbu"/><path class="q7w01z_om"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:gift-solid" /></template>
