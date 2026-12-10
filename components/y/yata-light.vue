<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hcoya1buv.css';
import '../../css/a/ao3yk8w0k.css';
import '../../css/w/wsh0x2b7a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="hcoya1buv"/><path class="ao3yk8w0k"/><path class="wsh0x2b7a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:yata-light" /></template>
