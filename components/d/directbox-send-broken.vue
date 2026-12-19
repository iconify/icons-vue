<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/ui7qhmauz.css';
import '../../css/f/f3ht2mbis.css';
import '../../css/b/bflvo6byv.css';
import '../../css/d/d6rph6n5k.css';
import '../../css/u/u6zals07a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ui7qhmauz"/><path class="f3ht2mbis"/><path class="bflvo6byv"/><path class="d6rph6n5k"/><path class="u6zals07a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:directbox-send-broken" /></template>
